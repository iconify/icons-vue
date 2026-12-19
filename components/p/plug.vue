<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcehq2bhq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jcehq2bhq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:plug" /></template>
