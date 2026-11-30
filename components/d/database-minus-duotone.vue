<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/b/bpl0xmbhf.css';
import '../../css/a/agx56bc7q.css';
import '../../css/w/wj-sklbxy.css';
import '../../css/i/ijrtv7bgq.css';
import '../../css/a/apiw5qbyf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="bpl0xmbhf"/><path class="agx56bc7q"/><path class="wj-sklbxy"/><path class="ijrtv7bgq"/><path class="apiw5qbyf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:database-minus-duotone" /></template>
