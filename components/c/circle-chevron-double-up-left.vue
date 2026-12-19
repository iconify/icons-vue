<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jh7267qvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jh7267qvq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-double-up-left" /></template>
