<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/swjxlti1t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="swjxlti1t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-curly-forward-slash" /></template>
