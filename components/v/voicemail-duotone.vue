<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b20hsqbmn.css';
import '../../css/j/jqqaabbnp.css';
import '../../css/n/ngi12obiy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b20hsqbmn"/><path class="jqqaabbnp"/><path class="b20hsqbmn"/><path class="jqqaabbnp"/><path class="ngi12obiy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:voicemail-duotone" /></template>
