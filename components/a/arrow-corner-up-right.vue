<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d5n1j62ng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d5n1j62ng"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-up-right" /></template>
