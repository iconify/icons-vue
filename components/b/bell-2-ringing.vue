<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hk8mpbf7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hk8mpbf7g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bell-2-ringing" /></template>
