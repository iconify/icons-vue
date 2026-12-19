<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bmv9aebpi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bmv9aebpi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-minus" /></template>
