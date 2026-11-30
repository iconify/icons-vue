<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jey_gobgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jey_gobgs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:new-relic-logo" /></template>
