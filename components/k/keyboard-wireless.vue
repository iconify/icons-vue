<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w7eqoub4o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w7eqoub4o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:keyboard-wireless" /></template>
