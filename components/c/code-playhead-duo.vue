<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ii5ycac-b.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/of44hm56s.css';
import '../../css/q/qdn4pmbua.css';
import '../../css/z/zuqzdjb-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ii5ycac-b secondary"/><g class="dt0cm9dhy primary"><path class="of44hm56s"/><path class="qdn4pmbua"/><path class="zuqzdjb-f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:code-playhead-duo" /></template>
