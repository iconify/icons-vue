<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dy_o_cbhl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dy_o_cbhl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-jpg" /></template>
