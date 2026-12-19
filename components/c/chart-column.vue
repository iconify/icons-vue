<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2n5h54qv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z2n5h54qv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-column" /></template>
