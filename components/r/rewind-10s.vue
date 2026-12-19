<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/soixpd1cc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="soixpd1cc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rewind-10s" /></template>
