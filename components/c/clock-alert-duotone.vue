<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vhc41sb9i.css';
import '../../css/i/iddrhtujz.css';
import '../../css/t/t79nqbbdy.css';
import '../../css/z/zysg12gyt.css';
import '../../css/g/gl3vn9r7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vhc41sb9i"/><path class="iddrhtujz"/><path class="t79nqbbdy"/><path class="zysg12gyt"/><path class="gl3vn9r7g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clock-alert-duotone" /></template>
