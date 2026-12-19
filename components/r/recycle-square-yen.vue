<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mk961br4e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mk961br4e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:recycle-square-yen" /></template>
