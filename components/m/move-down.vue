<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/go66grozv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="go66grozv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:move-down" /></template>
