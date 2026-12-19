<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bkh_wobea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bkh_wobea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-long-rectangle-tall" /></template>
