<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ejychwvzv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="ejychwvzv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qlementine-icons:arrows-up-down-16" /></template>
