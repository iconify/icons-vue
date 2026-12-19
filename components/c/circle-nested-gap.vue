<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x0321aczb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x0321aczb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-nested-gap" /></template>
