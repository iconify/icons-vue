<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pws3qpb-e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pws3qpb-e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:overline" /></template>
