<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qvkpydbyk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qvkpydbyk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-up-2-broken" /></template>
