<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g24iot14c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g24iot14c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-curly-question" /></template>
