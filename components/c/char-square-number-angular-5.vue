<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f8i40cb-h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f8i40cb-h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-angular-5" /></template>
