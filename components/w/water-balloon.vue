<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zl-lhcvdk.css';
import '../../css/t/tc880ykom.css';
import '../../css/m/mg9a3cb4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wm-k zl-lhcvdk"/><path class="tc880ykom wm-a"/><path class="mg9a3cb4z wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:water-balloon" /></template>
