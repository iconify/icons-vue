<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zks_122fj.css';
import '../../css/k/k06_o6u8a.css';
import '../../css/g/gnag09bxp.css';
import '../../css/v/v_6oumbep.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zks_122fj"><path class="k06_o6u8a wm-shadow"/><path class="gnag09bxp wm-k"/><path class="v_6oumbep wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:paisley" /></template>
