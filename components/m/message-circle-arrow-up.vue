<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/opm32jyaj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="opm32jyaj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-arrow-up" /></template>
