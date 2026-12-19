<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m24vb974d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m24vb974d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mirror-vert-top" /></template>
