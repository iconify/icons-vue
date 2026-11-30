<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x_6spmb5u.css';
import '../../css/e/e4wbpf5oi.css';
import '../../css/m/mja955j-z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x_6spmb5u"/><path class="e4wbpf5oi"/><path class="mja955j-z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:phone-incoming" /></template>
