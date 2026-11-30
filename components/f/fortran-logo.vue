<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ihxcqrb-i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ihxcqrb-i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fortran-logo" /></template>
