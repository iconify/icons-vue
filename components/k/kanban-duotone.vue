<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/d/dfdznmv6n.css';
import '../../css/a/ae4bzbbqx.css';
import '../../css/c/csu25ibol.css';
import '../../css/t/ti-aatbnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="dfdznmv6n"/><path class="ae4bzbbqx"/></g><path class="csu25ibol"/><path class="ti-aatbnp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:kanban-duotone" /></template>
