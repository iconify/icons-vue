<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n8j4qgbdl.css';
import '../../css/o/oniw4_b7w.css';
import '../../css/s/sjum3gblg.css';
import '../../css/c/c_gutr67v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n8j4qgbdl"/><path class="n8j4qgbdl"/><path class="oniw4_b7w"/><path class="sjum3gblg"/><path class="c_gutr67v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:badge-swiss-franc-duotone" /></template>
