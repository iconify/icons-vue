<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/z/z1_2f3d9v.css';
import '../../css/h/hhl6m7h4m.css';
import '../../css/x/xzwnk0dnv.css';
import '../../css/e/e68h271iz.css';
import '../../css/o/ogac021hk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="z1_2f3d9v"/><path class="hhl6m7h4m"/><path class="xzwnk0dnv"/><path class="e68h271iz"/><path class="ogac021hk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-pull-request-create-duotone" /></template>
