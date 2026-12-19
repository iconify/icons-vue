<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nn5ze39ba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nn5ze39ba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-line-bar" /></template>
