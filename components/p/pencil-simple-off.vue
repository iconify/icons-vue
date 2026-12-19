<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rrmd-dbkt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rrmd-dbkt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil-simple-off" /></template>
