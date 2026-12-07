<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v6f3_b5_m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v6f3_b5_m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="reicon:patreon" /></template>
