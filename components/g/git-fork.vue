<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kt5owkbbm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kt5owkbbm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-fork" /></template>
