<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v4jmx9w9l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v4jmx9w9l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-up-right-down-left" /></template>
