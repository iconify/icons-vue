<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ih6s9-ixz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ih6s9-ixz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-double-up-left" /></template>
