<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cfhur-byf.css';
import '../../css/l/ltt_gznen.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cfhur-byf"/><path class="ltt_gznen"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lock-open-contrast" /></template>
