<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mwnohdhal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mwnohdhal"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-angular-9" /></template>
