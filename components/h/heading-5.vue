<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gmb9lq9-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gmb9lq9-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heading-5" /></template>
