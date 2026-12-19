<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5t8ehbbp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5t8ehbbp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-angular-2" /></template>
