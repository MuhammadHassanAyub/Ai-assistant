# Ai-assistant


#include<iostream>
#include<string>
#include<fstream>
#include<sstream>

#include<windows.h> //colors,beep,sleep
#include<conio.h> //getch
#include<ctime> //date,time
#include<cstdlib> ///random



using namespace std;


void loading();
void login();
void command(string cmd);
void count();
void calc();
void game();
void guess();
void rps();
void dice();
void matrix();
void flip();
void joke();
void quote();
void saveChat(const string &cmd);

bool e = false;
string name = "user";


int main(){
	
	cout<<"\n\n        +=====================================================================+\n";
	cout<<"        |                                NOVA AI                              |\n";
	cout<<"        +=====================================================================+\n";
	cout<<"    	    |             Creator: M.Hassan Ayub    Don't Jinx it         	 |\n";
	cout<<"        +=====================================================================+\n\n\n";

	system("color 05"); // black purple
	loading();
    system("color 09"); // black blue
	login();
	system("color 0A"); //black green

	do{
		string cmd;
		cout<<"\nEnter your prompt : ";
		getline(cin,cmd);
		command(cmd);

	}while(!e);
	
	return 0;
}


void loading(){
	
	cout << "\n ============  Initializing AI Core...  ==============\n";
    cout << "\n      [";
    for(int i = 0; i < 30; i++)
    {
        cout << char(219); //print block 
        Sleep(100);
    }
    cout << "] 100%\n";
    cout << "\n\tAI Core Loaded Successfully.\n";
    cout << "\tLoading Memory...\n";
	Sleep(500);
	cout << "\tConnecting Database...\n";
	Sleep(500);
	cout << "\tStarting Neural Engine...\n";
	Sleep(1000);
	cout << "\n\t SYSTEM READY. \n\n";
	cout<<"\n=====================================================\n";	
	
};

void login(){
	

	cout<<"\n======================= LOGIN =======================\n";

	ofstream login("login.csv", ios::app);

	cout<<"\n  => Enter your Good name: ";
	getline(cin,name);
	
	
	string password;
    char ch;
    cout << "  => Enter Password: ";
    while((ch = getch()) != 13) 
    {
        password += ch;
        cout << '*';
    }
    
    login<<name<<","<<password<<endl;
    login.close();
    cout<<"\n====================================================\n";
    Sleep(1000);
    cout<<"\n             ====  GHOST MODE ON  ====";
	cout<<"\n====================================================\n";
};

void command(string cmd){
	
	saveChat("User: " + cmd);
	
	if(cmd == "hello" || cmd == "hi" || cmd == "hello ai" ){
		cout<<"\n\tHello! "<<name<<". How can i help you. \n\n";
	}
	
	else if(cmd == "/help"){
		
		cout<<"\n==================== Help ===========================\n";	
		cout<<"  there are following different types of prompts which i can answers!\n";
		cout<<"\n 1- /help ";
		cout<<"\n 2- /about";
		cout<<"\n 3- /exit";
		cout<<"\n 4- /date";
		cout<<"\n 5- /time";
		cout<<"\n 6- /calc";
		cout<<"\n 7- /joke";
		cout<<"\n 8- /quote";
		cout<<"\n 9- /system";
		cout<<"\n 10- /game";
		cout<<"\n 11- /matrix";
		cout<<"\n 12- /flip";
		cout<<"\n 13- /rcp";
		cout<<"\n 14- /dice";
		cout<<"\n 15- /guess";
		cout<<"\n 16- /count";
		cout<<"\n 17- /status";
		cout<<"\n 18- /clear";
		cout<<"\n 19- /view";
		cout<<"\n 20- /reset";
		cout<<"\n 21- hello , hi , hello ai";
		cout<<"\n 22- how are you";
		cout<<"\n 23- what is cpp";
		cout<<"\n 24- generate complete cpp notes";
		cout<<"\n 25- disadvantates of ai";
		cout<<"\n 26- advantages of ai";
		cout<<"\n 27- are you generated with the help of ai , are you ai generated ";
		cout<<"\n 28- bye , goodbye , bye ai ";
		cout<<"\n 29- /logs";
		cout<<"\n 30- who created you";
		cout<<"\n\n how can i help you! now...";
		cout<<"\n enter your command bellow";
		cout<<"\n=====================================================\n";	
	}
	if(cmd == "/about"){
		
    cout << "\n     ========================================";
    cout << "\n                ABOUT AI ASSISTANT";
    cout << "\n     ========================================";

    cout << "\n\nName    : Nova AI Assistant";
    cout << "\nVersion : 1.0";
    cout << "\nCreator : M Hassan Ayub";

    cout << "\n\nDescription:";
    cout << "\nA C++ based command-line AI assistant";
    cout << "\ndesigned to provide educational,";
    cout << "\nutility, and entertainment features.";

    cout << "\n\nFeatures:";
    cout << "\n- Help and command guide";
    cout << "\n- Date and time display";
    cout << "\n- Calculator";
    cout << "\n- Matrix hacked";
    cout << "\n- Coin flip simulator";
    cout << "\n- Dice roll simulator";
    cout << "\n- Number guessing game";
    cout << "\n- Rock Paper Scissors game";
    cout << "\n- Joke and quote generator";
    cout << "\n- System information viewer";
    cout << "\n- count down upto 5s";
    cout << "\n- Status monitoring";
    cout << "\n- Screen clear functionality";
    cout << "\n- View and reset stored data";
    cout << "\n- Basic AI-style conversation";

    cout << "\n\nPurpose:";
    cout << "\nThis project was created to practice";
    cout << "\nC++ programming, functions, loops,";
    cout << "\nconditions, file handling, arrays,";
    cout << "\nand basic AI simulation concepts.";

    cout << "\n\nThank you for using AI Assistant!";
    cout << "\n=====================================================\n";
	}
	else if(cmd == "/exit"){
		cout<<"\n====================== Bye ==========================\n";	
		cout<<"\n    System exiting...";
		Sleep(3000);
		cout<<"\n    Shuting down Nova Ai...";
		Sleep(2000);
		e = true;
	}
	
	else if(cmd == "/date"){
		time_t now = time(0);
    	tm *ltm = localtime(&now);
		cout<<"\n===================== Date ==========================\n\n";	
    	 cout << "             Date: "
         << ltm->tm_mday << "-"
         << 1 + ltm->tm_mon << "-"
         << 1900 + ltm->tm_year
         << endl;
         cout<<"\n====================================================\n";	
	}
	else if(cmd == "/time"){
		time_t now = time(0);
    	tm *ltm = localtime(&now);
		cout<<"\n======================= Time ========================\n\n";	
   		 cout << "             Time: "
         << ltm->tm_hour << ":"
         << ltm->tm_min << ":"
         << ltm->tm_sec
         << endl;
        cout<<"\n=====================================================\n";	 
	}

	else if(cmd == "/calc"){
		calc();
	}
	else if(cmd == "/system"){
		cout<<"\n             ===== SYSTEM REPORT =====\n";
		cout<<"               User         : M.Hassan Ayub";
		cout<<"               Computer     : DESKTOP-ABC123\n";
		cout<<"               OS           : Windows \n";
		cout<<"               AI Name      : NOVA Ai\n";
		cout<<"               AI Version   : 1.0\n";
		cout<<"\n=====================================================\n";	
	}
	
	else if(cmd == "/joke"){
		joke();
	}
	else if(cmd == "/quote"){
		quote();
	}

	else if(cmd == "/game"){
		game();
	}
	else if(cmd == "/matrix"){
		matrix();
	}
	else if(cmd == "/flip"){
		flip();
	}
	else if(cmd == "/dice"){
		dice();
	}
	else if(cmd == "/rps"){
		rps();
	}
	else if(cmd == "/guess"){
		guess();
	}
	else if(cmd == "/count"){
		count();
	}

	else if(cmd == "/status"){
    	int memory = rand() % 40 + 30;   // 30-69%
    	int cpu = rand() % 50 + 20;      // 20-69%

    	cout << "\n       ========== NOVA AI STATUS ==========\n";
    	cout << "              Status        : ONLINE\n";
    	cout << "              AI Version    : 1.0\n";
    	cout << "              CPU Usage     : " << cpu << "%\n";
    	cout << "              Memory Usage  : " << memory << "%\n";
    	cout << "              Security      : ACTIVE\n";
    	cout << "              Threats Found : ~ infinite ~\n";
    	cout<<"\n=====================================================\n";	
	}
	else if(cmd == "/reset"){
		cout<<"============== Reseting your Ai Assistant============";
		Sleep(3000);
		system("cls");
		loading();
	}
	else if(cmd == "/logs"){
		
		ifstream file("login.csv");
		
		cout<<"\n======================= LOGs ========================\n";
    	string line;

    	if (!file) {
        	cout << "No chat history found.\n";
        	return;
    	}

		cout << "\tName:  Password\n";
    	cout << "----------------------------------------------------\n";
    	while (getline(file, line)) {
    		
        	stringstream slog(line);
        	
        	string sname, spassword;
        	
        	getline(slog, sname, ',');
        	getline(slog, spassword, ',');
        	
        	cout << "\t" << sname << ":  " << spassword << endl;
    	}

    	file.close();
    	cout<<"\n=====================================================\n";	

	}
	else if(cmd == "/view"){
		
		ifstream file("chat.txt");
		cout<<"\n===================== HISTORY =======================\n";
    	string line;

    	if (!file) {
        	cout << "No chat history found.\n";
        	return;
    	}

    	while (getline(file, line)) {
        	cout << line << endl;
    	}

    	file.close();
    	cout<<"\n=====================================================\n";	

	}
	else if(cmd == "/clear"){
    	
    	ofstream file("chat.txt", ios::trunc); // delete all content
    	file.close();
    	cout <<"\n============= Chat history cleared! =================\n";

	}

	else if(cmd == "who created you"){
		
		cout << "\n  "<<"Developed by M. Hassan Ayub, Software Engineering Student,\n"
			<<"as an intelligent C++-based virtual assistant, designed to\n"
     << "execute commands, automate tasks, and showcase the practical\n"
     << "implementation of modern programming concepts.\n"<<endl;
	
	}
	else if(cmd == "how are you"){
		string replies[] = {
        "\n\tI'm doing great!\n",
        "\n\tAll systems running fine.\n",
        "\n\tI'm good, thanks for asking!\n",
        "\n\tFeeling awesome today!\n"
    	};

    	cout << replies[rand() % 4] << endl;
	}
	else if(cmd == "what is cpp"){
		string replies[] = {
        "C++ is a powerful programming language created by Bjarne Stroustrup.",
        "C++ is used for building software, games, and high-performance systems.",
        "C++ is a general-purpose language known for speed and control."
    	};

    	cout <<"\n"<<replies[rand() % 3] <<"\n"<< endl;
	}
	else if(cmd == "generate complete cpp notes"){
			
		cout << "\n=====================================================\n";
    	cout << "                COMPLETE C++ NOTES";
    	cout << "\n=====================================================\n\n";

    	cout << "1. WHAT IS C++?\n";
    	cout << "- C++ is a general-purpose programming language.\n";
    	cout << "- Created by Bjarne Stroustrup.\n";
    	cout << "- Used for games, software, OS, and high performance systems.\n\n";

    	cout << "2. BASIC STRUCTURE\n";
    	cout << "- #include <iostream>\n";
    	cout << "- using namespace std;\n";
    	cout << "- int main() { }\n\n";

    	cout << "3. DATA TYPES\n";
    	cout << "- int, float, double, char, string, bool\n\n";

    	cout << "4. INPUT / OUTPUT\n";
    	cout << "- cin >> variable;\n";
    	cout << "- cout << \"text\";\n\n";

    	cout << "5. CONTROL STATEMENTS\n";
    	cout << "- if, else, switch\n";
    	cout << "- loops: for, while, do-while\n\n";

    	cout << "6. FUNCTIONS\n";
    	cout << "- Used to divide code into blocks\n";
    	cout << "- Example: void show();\n\n";

    	cout << "7. OOP (OBJECT ORIENTED PROGRAMMING)\n";
    	cout << "- Class and Object\n";
    	cout << "- Encapsulation\n";
    	cout << "- Inheritance\n";
    	cout << "- Polymorphism\n\n";
	
	    cout << "8. FILE HANDLING\n";
    	cout << "- ofstream (write)\n";
    	cout << "- ifstream (read)\n";
    	cout << "- fstream (both)\n\n";

    	cout<<"\n=====================================================\n";	
    	cout << "        End of Notes - Happy Coding!";
		cout<<"\n=====================================================\n\n";	
	
	}
	else if(cmd == "advantages of ai") {

    cout<<"\n=====================================================\n";	
    cout << "               ADVANTAGES OF AI";
    cout<<"\n=====================================================\n\n";	

    cout << "1. NEVER GETS TIRED\n";
    cout << "- AI works 24/7 without breaks.\n";
    cout << "- Unlike humans who need rest and sleep.\n\n";

    cout << "2. SUPER FAST\n";
    cout << "- AI processes information very quickly.\n";
    cout << "- It gives results faster than manual thinking.\n\n";

    cout << "3. NO EMOTIONAL DISTRACTION\n";
    cout << "- AI does not get emotional or distracted.\n";
    cout << "- It follows instructions consistently.\n\n";

    cout << "4. ERROR DETECTION\n";
    cout << "- AI can help identify errors quickly.\n";
    cout << "- Useful in debugging and analysis.\n\n";

    cout << "5. FAST LEARNING AND PROCESSING\n";
    cout << "- AI can learn patterns from large data sets.\n";
    cout << "- It improves performance over time.\n\n";

    cout << "6. HELPFUL IN MANY FIELDS\n";
    cout << "- AI is used in education, healthcare, software, and more.\n";
    cout << "- It assists humans in complex tasks.\n\n";

    cout << "========================================\n";
    cout << "   END OF INFORMATION\n";
    cout << "========================================\n";
}
	else if(cmd == "disadvantages of ai") {

    cout<<"\n=====================================================\n";	
    cout << "               DISADVANTAGES OF AI";
    cout<<"\n=====================================================\n\n";	

    cout << "1. JOB REPLACEMENT\n";
    cout << "- AI can replace humans in many jobs.\n";
    cout << "- Especially in repetitive and manual tasks.\n\n";

    cout << "2. HIGH COST\n";
    cout << "- Developing and maintaining AI systems is expensive.\n";
    cout << "- Requires powerful hardware and resources.\n\n";

    cout << "3. LACK OF HUMAN EMOTIONS\n";
    cout << "- AI cannot truly understand emotions.\n";
    cout << "- It cannot replace human empathy.\n\n";

    cout << "4. DEPENDENCY ON TECHNOLOGY\n";
    cout << "- Humans may become too dependent on AI systems.\n";
    cout << "- This can reduce critical thinking skills.\n\n";

    cout << "5. SECURITY RISKS\n";
    cout << "- AI can be misused for hacking or cyber attacks.\n";
    cout << "- Data privacy can be at risk.\n\n";

    cout << "6. NO COMMON SENSE\n";
    cout << "- AI follows data, not real-world understanding.\n";
    cout << "- It can make wrong decisions in unknown situations.\n\n";

    cout << "========================================\n";
    cout << "   END OF INFORMATION\n";
    cout << "========================================\n";
}
	else if(cmd == "are you ai generated") {

    cout<<"\n=====================================================\n";	
    cout << "                     ANSWER";
    cout<<"\n=====================================================\n\n";	

    cout << "I was not found in a factory or downloaded from a secret server.\n";
    cout << "I just appeared after a lot of keyboard typing and coffee-powered logic.\n\n";

    cout << "Some people say I think like a machine...\n";
    cout << "But honestly, I also get confused when humans say 'easy code' 😄\n\n";

    cout << "So am I AI generated?\n";
    cout << "Let’s just say I was built with a lot of curiosity and a bit of chaos.\n\n";

    cout<<"\n=====================================================\n";	
}
	else if(cmd == "bye" || cmd == "goodbye" || cmd == "bye ai"){

		cout<<"\n=====================================================\n";	
    	cout << "                    GOODBYE";
    	cout<<"\n=====================================================\n\n";	

    	cout << "It was nice talking with you.\n\n";
    	cout << "I will be here whenever you come back.\n\n";
    	cout << "Take care and keep coding.\n";

    	cout<<"\n=====================================================\n\n";	
    	
    	
    	Sleep(5000);
    	e=true;
	}
	else {
		cout <<"\n=================| Kamal ay |=================\n------ why you not entering the correct command ------";
	}
	
	
};

//////////////////////////////////////////

void calc(){
	
	float n1,n2;
	char op1;
	cout<<"===============| CALCULATION MODE ON |===============\n";
	cout<<"\n => You entered command for calculations\n => make sure that you must have to add spaces b/w; forExample (2 + 2)\n => enter your equation to calculate: ";
	cin>>n1>>op1>>n2;
	
	if(op1 == '+') {
		cout<<"\nAnswer: "<<n1+n2<<endl;
	}
	else if(op1 == '-'){
		cout<<"\nAnswer: "<<n1-n2<<endl;
	}
	else if(op1 == '/'){
		cout<<"\nAnswer: "<<n1/n2<<endl;
	}
	else if(op1 == '*'){
		cout<<"\nAnswer: "<<n1*n2<<endl;
	}
	else if(op1 == '%'){
		cout<<"\nAnswer: "<<(int)n1%(int)n2<<endl;
	}
	else{
		cout<<"\nIdiot, read instuctions carefully";
	}
	cout<<"\n=====================================================\n";
	

};

void saveChat(const string &text) {
    ofstream file("chat.txt", ios::app);  // append mode

    file << text << endl;

    file.close();
}

////////////////games/////////////////////

void game(){
	cout<<"\n===================== Games =========================\n";	
	cout<<"\n 1 matrix";
	cout<<"\n 2 coin flip";
	cout<<"\n 3 role dice";
	cout<<"\n 4 guess the number";
	cout<<"\n 5 rock paper scissor\n";
	cout<<"enter your choise: ";
	int choise;
	cin>>choise;
	if(choise == 1){
		matrix();
	}
	else if(choise == 2){
		flip();
	}
	else if(choise == 3){
		dice();
	}
	else if(choise == 4){
		guess();
	}
	else if(choise == 5){
		rps();
	}
	else{
		cout<<"enter correct choise";
	}
	
	cout<<"\n=====================================================\n";	
};

void guess(){
	cout<<"\n============== Guess the number =====================\n";	
	cout<<"    You have 5 attempt to guess the number between 1-10\n";
	int random = rand()%10+1;
	for(int i=1 ; i<=5 ; i++){
		int guess = 0;
		cout<<" \nenter your guess: ";
		cin>>guess;
		if(guess == random){
			cout<<"\nCONGRATS!\n";
			cout<<"\nyou guessed the number! ";
			break;
		}
	cout<<"\n=====================================================\n";		
	}
}

void rps(){
		cout<<"\n=========== Rock , Paper , Scissor =================\n";
		Sleep(1000);
		Beep(900,300);
		cout<<"\nrock\t";	
		Sleep(1000);
		Beep(900,300);
		cout<<"paper\t";	
		Sleep(1000);
		Beep(900,300);
		cout<<"scissor\n\n";
		
		Sleep(500);
		cout<<"Ai choise: ";
		
		int random = rand()%3;
//		cout<<random;
			if(random == 1){
				Beep(200,200);
				cout<<"rock";
		    }
		    else if(random==2){
		    	Beep(200,200);
		    	cout<<"scissor";
			}
			else{
				Beep(200,200);
				cout<<"paper";
			}
			
		cout<<"\n=====================================================";	
};

void dice(){
	cout<<"\n================== Dice roll ========================\n";
	cout<<"\n      Dice starts rolling\n\n";
	Sleep(2000);
	cout<<"       "<<(rand()%6)+1<<" Dots on dice";
	cout<<"\n=====================================================";
};

void matrix(){
	for(int i=0; i<=10000 ; i++){
			
			if(rand()%2 == 1){
				cout<<"1";
			}
			else{
				cout<<"0";
			}
		}
	
};

void flip(){
	
	cout<<"\n=================== Coin Flip =======================\n";
	cout <<"\n        Coin is fliping.\n";
	Sleep(3000);
	if(rand()%2 == 1){
				cout<<"\n         Heads";
			}
			else{
				cout<<"\n         Tails";
			}
	cout<<"\n\n=====================================================";
};

void count(){
	cout << "\n========== SELF DESTRUCT ACTIVATED! =================\n\n";

    for(int i = 5; i >= 0; i--)
    {
        cout <<"\t"<<i << endl;
        Beep(1000, 300);
        Sleep(1000);
    }
	Beep(200,200);
    cout << "\n================ Just kidding!  :) ================== \n";
}

////////////quotes and jokes////////////

void quote(){
	string quotes[5] = {
        "Success is built one small step at a time.",
        "Dream big, start small, act now.",
        "Discipline beats motivation every day.",
        "Mistakes are proof that you are trying.",
        "Stay patient and trust your journey."
    };
    
    int random =0;
    random = rand()%5;
    cout<<"\n===================== Quote =========================\n";
    cout<<"\n Quote Generated: "<<" \" "<<quotes[random]<<" \" "<<endl;
    cout<<"\n=====================================================";
};

void joke(){
	string jokes[5]={
		"Why do programmers prefer dark mode? Because light attracts bugs.",
        "Why did the computer go to therapy? It had too many bytes of emotional baggage.",
        "Why was the JavaScript developer sad? Because he did not know how to 'null' his feelings.",
        "Why do C++ developers wear glasses? Because they cannot C#.",
        "Why did the programmer quit his job? Because he did not get arrays."
	};
	
	int random =0;
    random = rand()%5;
    
    cout<<"\n====================== Joke =========================\n";
    cout<<"\n Joke Generated: "<<" \" "<<jokes[random]<<" \" "<<endl;
    cout<<"\n=====================================================";
};
