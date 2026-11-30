<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kou1c8quq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kou1c8quq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rollbar-logo" /></template>
