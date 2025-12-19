node('built-in')

{

stage('ContinuousDownload_master')
         {
    git 'https://github.com/AndriyKalashnykov/tomcat-root-war
        }

stage('Continuousbuild_master')
         {
            sh 'mvn package'
        }

}
