<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h8_-rsnep.css';
import '../../css/e/eq0cn9bif.css';
import '../../css/i/iglvfzb0e.css';
import '../../css/c/cumfr-bgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h8_-rsnep"/><path class="eq0cn9bif"/><path class="h8_-rsnep"/><path class="iglvfzb0e"/><path class="cumfr-bgm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:skull-duotone" /></template>
