<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s654bac_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s654bac_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-right-xs" /></template>
