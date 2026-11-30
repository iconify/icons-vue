<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/u/uey5mlo9x.css';
import '../../css/y/yu1df4bku.css';
import '../../css/s/skvpddbve.css';
import '../../css/o/o3l-rc6aw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="uey5mlo9x"/><path class="yu1df4bku"/><path class="skvpddbve"/><path class="o3l-rc6aw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wifi-pen-duotone" /></template>
