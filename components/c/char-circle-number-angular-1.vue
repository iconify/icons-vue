<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vvf0lwk9c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vvf0lwk9c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-angular-1" /></template>
