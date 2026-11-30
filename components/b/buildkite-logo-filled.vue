<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aze4c77lc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aze4c77lc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:buildkite-logo-filled" /></template>
