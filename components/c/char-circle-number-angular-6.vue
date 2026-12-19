<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dy80idbke.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dy80idbke"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-angular-6" /></template>
