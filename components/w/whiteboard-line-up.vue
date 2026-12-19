<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pcg0_nb3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pcg0_nb3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:whiteboard-line-up" /></template>
