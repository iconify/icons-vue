<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jjmxp8gud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jjmxp8gud"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:headless-ui-logo-filled" /></template>
