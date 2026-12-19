<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k50kqzbxg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k50kqzbxg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:computer-use-scan-solid" /></template>
