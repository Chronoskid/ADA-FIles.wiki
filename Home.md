-- Charles Kirk
-- 4/8/15
-- Course ITEC 320
--
-- Purpose : Does Operations from left to right as well as Properly
-- Does not Check for Errors
-- Operators are *,/,-,+,=
-- Used Some Online Resources To Help With Doing Stack Operations
---------------------------------------------------------------------
-- Input
---------------------------------------------------------------------
-- 2+3*5=
-- 2 * 3 + 5=
--
-- -2 + -2 =
--
-- 2 * (3 + 4)  =
--
-- 2 + (3 + 4) *5 =
--
-- -2--3=
--
-- (1+2) * (3 * (5 + 5) + (6 * 7)) * 7  =
--
-- 2
-- +
-- 2
-- =
--
-- 3 =
-- 2-5=  16/3=
--
-- 1 + 2 + 3 + 4 + 5 + 6 =
---------------------------------------------------------------------
-- Output
---------------------------------------------------------------------
--2 + 3 * 5 = 25
--2 + 3 * 5 = 17
--2 * 3 + 5 = 11
--2 * 3 + 5 = 11
---2 + -2 = -4
---2 + -2 = -4
--2 * (3 + 4) = 14
--2 * (3 + 4) = 14
--2 + (3 + 4) * 5 = 45
--2 + (3 + 4) * 5 = 37
---2 - -3 = 1
---2 - -3 = 1
--(1 + 2) * (3 * (5 + 5) + (6 * 7)) * 7 = 1512
--(1 + 2) * (3 * (5 + 5) + (6 * 7)) * 7 = 1512
--2 + 2 = 4
--2 + 2 = 4
--3 = 3
--3 = 3
--2 - 5 = -3
--2 - 5 = -3
--16 / 3 = 5
--16 / 3 = 5
--1 + 2 + 3 + 4 + 5 + 6 = 21
--1 + 2 + 3 + 4 + 5 + 6 = 21
---------------------------------------------------------------------
WITH Ada.Text_IO; USE Ada.Text_IO;
WITH Ada.Integer_Text_IO; USE Ada.Integer_Text_IO;
WITH Ada.Strings.Unbounded; USE Ada.Strings.Unbounded;
WITH Ada.Strings.Unbounded.Text_IO; USE Ada.Strings.Unbounded.Text_IO;
WITH Ada.Characters.Handling; USE Ada.Characters.Handling;
WITH StackPkg;

PROCEDURE Opcalcs IS

   -- Creates Package Size Of 100
   PACKAGE Operand_Stacks IS NEW StackPkg(100,Integer);
   PACKAGE Operator_Stacks IS NEW StackPkg(100,Character);
   PACKAGE Num_S RENAMES Operand_Stacks;
   PACKAGE Op_S RENAMES Operator_Stacks;
   USE Op_S;
   USE Num_S;

   PROCEDURE Operation (
         -- Does Regular Operation
         Operand_Stack  : IN OUT Num_S.Stack;
         Operator_Stack : IN OUT Op_S.Stack) IS

      Left,
      Right    : Integer;
      Operator : Character;

   BEGIN
      Right:= Top(Operand_Stack); -- Gets Right Side
      Pop(Operand_Stack); -- Pops To Next Level
      Left:= Top(Operand_Stack); -- Gets Left Side
      Pop(Operand_Stack);
      Operator:= Top(Operator_Stack); -- Gets Operator
      Pop(Operator_Stack);

      CASE Operator IS -- Does Operation
         WHEN '+' =>
            Num_S.Push(Left + Right,Operand_Stack);
         WHEN '-' =>
            Num_S.Push(Left - Right,Operand_Stack);
         WHEN '*' =>
            Num_S.Push(Left * Right,Operand_Stack);
         WHEN '/' =>
            Num_S.Push(Left / Right,Operand_Stack);
         WHEN OTHERS =>
            NULL;
      END CASE;
   END Operation;

   PROCEDURE LeftOperation (
         -- Does Same As The Above But For LeftPriority
         Dupe_Operand_Stack  : IN OUT Num_S.Stack;
         Dupe_Operator_Stack : IN OUT Op_S.Stack) IS

      Left,
      Right    : Integer;
      Operator : Character;

   BEGIN

      Right:= Top(Dupe_Operand_Stack);
      Pop(Dupe_Operand_Stack);
      Left:= Top(Dupe_Operand_Stack);
      Pop(Dupe_Operand_Stack);
      Operator:= Top(Dupe_Operator_Stack);
      Pop(Dupe_Operator_Stack);

      CASE Operator IS
         WHEN '+' =>
            Num_S.Push(Left + Right,Dupe_Operand_Stack);
         WHEN '-' =>
            Num_S.Push(Left - Right,Dupe_Operand_Stack);
         WHEN '*' =>
            Num_S.Push(Left * Right,Dupe_Operand_Stack);
         WHEN '/' =>
            Num_S.Push(Left / Right,Dupe_Operand_Stack);
         WHEN OTHERS =>
            NULL;
      END CASE;
   END LeftOperation;

   FUNCTION Prio ( -- Sets Priority For Regular Operation
         Operator : Character)
     RETURN Natural IS
   BEGIN
      CASE Operator IS
         WHEN '+' | '-' =>
            RETURN 1;
         WHEN '*' | '/' =>
            RETURN 2;
         WHEN '#' | '(' =>
            RETURN 0;
         WHEN OTHERS =>
            RAISE Program_Error;
      END CASE;
   END Prio;

   FUNCTION PrioLeft ( -- Does Left to Right Priority Operation
         Operator : Character)
     RETURN Natural IS
   BEGIN
      CASE Operator IS
         WHEN '+' | '-' | '*' | '/' =>
            RETURN 1;
         WHEN '#' | '(' =>
            RETURN 0;
         WHEN OTHERS =>
            RAISE Program_Error;
      END CASE;
   END PrioLeft;

   PROCEDURE Calculator IS

      Data                : Unbounded_String; -- Holds Equation
      Operator_Stack      : Op_S.Stack; -- Holds Nums
      Operand_Stack       : Num_S.Stack; -- Holds Op
      Dupe_Operator_Stack : Op_S.Stack; -- Copy Of Num Stack
      Dupe_Operand_Stack  : Num_S.Stack; -- Copy Of Op Stack
      Operator            : Character; -- Gets The Sign
      Operand             : Integer; -- Gets The Number
      EOL                 : Boolean; -- End Of Line Boolean
      Sp                  : CONSTANT Character := ' '; -- Space Holder
      Maximum             : CONSTANT Integer := 100; -- Maximum
      Count               : Integer RANGE 0..Maximum; -- Counts Input

   BEGIN

      Op_S.Push('#',Operator_Stack); -- Creates a Range Of Where To Stop
      Op_S.Push('#',Dupe_Operator_Stack); -- Is a Copy Of Operator Stack
      Data:= To_Unbounded_String(""); -- Emptys Data
      Count:= 0; -- Counts Number Of Operands and Operators

      LOOP
         LOOP -- Skips All White Space and EOL
            Look_Ahead(Operator,EOL);
            IF EOL THEN
               Skip_Line;
            ELSIF Operator = ' ' THEN
               Get(Operator);
            ELSE
               EXIT;
            END IF;
         END LOOP;

         IF Count = Maximum THEN
            RAISE Constraint_Error;
         END IF;

         -- Checks To See If a Negative Is Entered
         CASE Top(Operator_Stack) IS
            WHEN '+' | '-' | '*' | '/' | '(' | '#'=>
               IF Operator = '-' THEN

                  Get(Operand);
                  Count:= Count + 1;
                  Data:= Data &
                     To_Unbounded_String(Integer'Image(Operand));
                  Num_S.Push(Operand,Operand_Stack); -- Pushes Operand
                  Num_S.Push(Operand,Dupe_Operand_Stack);

               END IF;
            WHEN OTHERS =>
               NULL;
         END CASE;

         IF Is_Digit(Operator) THEN -- Checks If Input Is a Number

            Get(Operand);
            Count:= Count + 1;
            Data:= Data & -- Removes ' ' From a Positive Number
               Delete(To_Unbounded_String(Integer'Image(Operand)),1,1);
            Num_S.Push(Operand,Operand_Stack); -- Pushes Number In To Stack
            Num_S.Push(Operand,Dupe_Operand_Stack);

            LOOP -- Immediatly Afterwards Gets Next Operator
               Look_Ahead(Operator,EOL);
               IF EOL THEN
                  Skip_Line;
               ELSIF Operator = ' ' THEN
                  Get(Operator);
               ELSE
                  EXIT;
               END IF;
            END LOOP;

            IF Count = Maximum THEN
               RAISE Constraint_Error;
            END IF;

            Get(Operator); -- Adds Operator To Stack
            Count:= Count + 1;

            CASE Operator IS
               WHEN '+' | '-' | '*' | '/' =>
                  WHILE Prio(Operator) <=
                        Prio(Top(Operator_Stack)) LOOP

                     Operation(Operand_Stack,Operator_Stack);

                  END LOOP;
                  WHILE PrioLeft(Operator) <=
                        PrioLeft(Top(Dupe_Operator_Stack)) LOOP

                     LeftOperation(Dupe_Operand_Stack,Dupe_Operator_Stack);

                  END LOOP;

                  Data:= Data & Sp & Operator & Sp;
                  Op_S.Push(Operator,Operator_Stack); -- Stacks Operator Sign
                  Op_S.Push(Operator,Dupe_Operator_Stack); -- Copy The Input

               WHEN '(' =>              -- Stack Left '('

                  Data:= Data & Operator;
                  Op_S.Push(Operator,Operator_Stack);
                  Op_S.Push(Operator,Dupe_Operator_Stack);

               WHEN ')' =>              -- Unwinds To '('
                  WHILE Prio(Top(Operator_Stack)) > Prio('(') LOOP
                     Operation(Operand_Stack,Operator_Stack);
                  END LOOP;

                  WHILE PrioLeft(Top(Dupe_Operator_Stack)) >
                        PrioLeft('(') LOOP

                     LeftOperation(Dupe_Operand_Stack,Dupe_Operator_Stack);
                  END LOOP;

                  Data:= Data & Operator;
                  Operator:= Top(Operator_Stack);
                  Pop(Operator_Stack);
                  Operator:= Top(Dupe_Operator_Stack);
                  Pop(Dupe_Operator_Stack);

               WHEN '=' => -- Exits If '=' Is Read

                  Data:= Data & Sp & Operator & Sp;
                  EXIT;

               WHEN OTHERS => -- Doesn't Do Anything For Anything Else On Error
                  NULL;
            END CASE;
         ELSE

            Get(Operator);
            Count:= Count + 1;

            CASE Operator IS -- Does the Same as Above
               WHEN '+' | '-' | '*' | '/' =>

                  WHILE Prio(Operator) <=
                        Prio(Top(Operator_Stack)) LOOP
                     Operation(Operand_Stack,Operator_Stack);
                  END LOOP;

                  WHILE PrioLeft(Operator) <=
                        PrioLeft(Top(Dupe_Operator_Stack)) LOOP
                     LeftOperation(Dupe_Operand_Stack,Dupe_Operator_Stack);
                  END LOOP;

                  Data:= Data & Sp & Operator & Sp;
                  Op_S.Push(Operator,Operator_Stack);
                  Op_S.Push(Operator,Dupe_Operator_Stack);

               WHEN '(' =>              -- Stacks '('

                  Data:= Data & Operator;
                  Op_S.Push(Operator,Operator_Stack);
                  Op_S.Push(Operator,Dupe_Operator_Stack);

               WHEN ')' =>              -- Unwinds Stack Back To '('
                                        -- For Both Copies
                  WHILE Prio(Top(Operator_Stack)) > Prio('(') LOOP
                     Operation(Operand_Stack,Operator_Stack);
                  END LOOP;

                  WHILE PrioLeft(Top(Dupe_Operator_Stack)) >
                        PrioLeft('(') LOOP
                     LeftOperation(Dupe_Operand_Stack,Dupe_Operator_Stack);
                  END LOOP;

                  Data:= Data & Operator;
                  Operator:= Top(Operator_Stack);
                  Pop(Operator_Stack);
                  Operator:= Top(Dupe_Operator_Stack);
                  Pop(Dupe_Operator_Stack);

               WHEN '=' =>

                  Data:= Data & Sp & Operator & Sp;
                  EXIT;

               WHEN OTHERS =>
                  NULL;
            END CASE;
         END IF;
      END LOOP;

      WHILE Prio(Top(Operator_Stack)) > Prio('#') LOOP
         -- Unwinds Stack and Does Rest Of The Calculations
         Operation(Operand_Stack,Operator_Stack);
      END LOOP;

      WHILE PrioLeft(Top(Dupe_Operator_Stack)) > PrioLeft('#') LOOP
         -- Unwinds Stack For The Copy And Does Rest Of The Calculations
         LeftOperation(Dupe_Operand_Stack,Dupe_Operator_Stack);
      END LOOP;

      -- Displays Both Left And Regular Stack Operation
      IF Top(Operator_Stack) = '#' THEN

         Put(Sp & Data);
         Put(Top(Dupe_Operand_Stack), Width => 1);
         New_Line;
         Put(Sp & Data);
         Put(Top(Operand_Stack), Width => 1);
         New_Line;

      END IF;
   END Calculator;

BEGIN -- Main Program
   WHILE NOT End_Of_File LOOP
      Calculator;
   END LOOP;
END Opcalcs;

