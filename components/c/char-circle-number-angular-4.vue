<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v5s66dtgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v5s66dtgc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-angular-4" /></template>
