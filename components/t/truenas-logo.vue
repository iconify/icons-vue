<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oapvppbjq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oapvppbjq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:truenas-logo" /></template>
