<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wdh1h3b9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wdh1h3b9w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-bracket-down" /></template>
