<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/drvry6qhg.css';
import '../../css/k/ky4gs08fh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="drvry6qhg secondary"/><path class="ky4gs08fh primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:netflix-duo" /></template>
