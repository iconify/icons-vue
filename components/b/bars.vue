<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r3quvmbqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r3quvmbqm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:bars" /></template>
