<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mvjf2ebxj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mvjf2ebxj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:appsignal-logo" /></template>
