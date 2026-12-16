<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iofca4hfs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iofca4hfs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:bars-filter" /></template>
