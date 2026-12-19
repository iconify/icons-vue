<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/swrl5ubkn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="swrl5ubkn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:2-ellipses-5" /></template>
