<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c2nx_6bwv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c2nx_6bwv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shield-off" /></template>
