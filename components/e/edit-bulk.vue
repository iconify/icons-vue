<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vmu4npywa.css';
import '../../css/t/t5cm36bpd.css';
import '../../css/l/lykv9eo9e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vmu4npywa"/><path class="t5cm36bpd"/><path class="lykv9eo9e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:edit-bulk" /></template>
