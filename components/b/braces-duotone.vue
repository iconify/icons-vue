<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wj7fc-bap.css';
import '../../css/z/zxjtai3qa.css';
import '../../css/b/bapextbar.css';
import '../../css/l/l-52ecb-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wj7fc-bap"/><path class="zxjtai3qa"/><path class="bapextbar"/><path class="l-52ecb-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:braces-duotone" /></template>
