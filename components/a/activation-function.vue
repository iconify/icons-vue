<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ist9t6blf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ist9t6blf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:activation-function" /></template>
