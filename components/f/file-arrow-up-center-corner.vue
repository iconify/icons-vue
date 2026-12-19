<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ulkm2vb0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ulkm2vb0o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-arrow-up-center-corner" /></template>
