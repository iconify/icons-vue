<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ivl2zibid.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ivl2zibid"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-left" /></template>
