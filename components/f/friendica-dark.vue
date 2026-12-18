<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o4l3__i_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="o4l3__i_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:friendica-dark" /></template>
