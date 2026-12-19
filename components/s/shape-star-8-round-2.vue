<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gccmqrb_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gccmqrb_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-star-8-round-2" /></template>
