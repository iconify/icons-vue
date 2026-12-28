<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uk-_x7bdn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uk-_x7bdn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:worm" /></template>
