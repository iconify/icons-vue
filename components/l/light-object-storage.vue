<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f4rs46bcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f4rs46bcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:light-object-storage" /></template>
