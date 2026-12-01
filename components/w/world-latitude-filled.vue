<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ik9nmshcq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ik9nmshcq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:world-latitude-filled" /></template>
