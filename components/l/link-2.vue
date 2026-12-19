<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilu1-h-0t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilu1-h-0t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:link-2" /></template>
