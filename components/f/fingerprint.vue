<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l1c64coeq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l1c64coeq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fingerprint" /></template>
