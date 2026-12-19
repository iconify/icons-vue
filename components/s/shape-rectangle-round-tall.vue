<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ikaue46cc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ikaue46cc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-rectangle-round-tall" /></template>
