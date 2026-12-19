<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hvt6qvbri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hvt6qvbri"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-line-right" /></template>
