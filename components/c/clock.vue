<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f4a551t4p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f4a551t4p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clock" /></template>
