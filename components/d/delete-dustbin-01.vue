<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uxtb3obkt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uxtb3obkt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:delete-dustbin-01" /></template>
