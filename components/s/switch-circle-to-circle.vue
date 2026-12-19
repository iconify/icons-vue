<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ekr5u-bxs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ekr5u-bxs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:switch-circle-to-circle" /></template>
