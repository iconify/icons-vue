<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w1kozkbcy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w1kozkbcy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lazyvim-logo-filled" /></template>
