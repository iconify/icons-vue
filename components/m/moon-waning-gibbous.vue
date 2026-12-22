<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv8zqwdlz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sv8zqwdlz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:moon-waning-gibbous" /></template>
