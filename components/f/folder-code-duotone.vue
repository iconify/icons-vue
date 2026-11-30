<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t_hl83buc.css';
import '../../css/y/yublfibgm.css';
import '../../css/l/lss-s8b_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t_hl83buc"/><path class="yublfibgm"/><path class="lss-s8b_a"/><path class="t_hl83buc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-code-duotone" /></template>
