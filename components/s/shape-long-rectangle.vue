<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ud53zfe7s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ud53zfe7s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-long-rectangle" /></template>
