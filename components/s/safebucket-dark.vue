<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uqb0-tlrd.css';
import '../../css/x/x8gfh8bsy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="uqb0-tlrd"/><path class="x8gfh8bsy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:safebucket-dark" /></template>
