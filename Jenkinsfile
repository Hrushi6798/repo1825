node('built-in') 
{
    stage('Continuous Download_master') 
	{
    git 'https://github.com/yankils/hello-world.git'
	}
    stage('Continuous Build') 
	{
    sh label: '', script: 'mvn package_master'
	}
}
