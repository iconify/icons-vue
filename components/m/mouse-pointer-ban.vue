<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/a/aidi3v1hu.css';
import '../../css/m/me7tiubnu.css';
import '../../css/o/oh73o5emu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="aidi3v1hu"/><path class="me7tiubnu"/><path class="oh73o5emu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:mouse-pointer-ban" /></template>
