<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtdng1gvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gtdng1gvw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pen-simple" /></template>
