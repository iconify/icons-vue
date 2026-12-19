<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qdy8olb3p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qdy8olb3p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-wide-up-xs" /></template>
