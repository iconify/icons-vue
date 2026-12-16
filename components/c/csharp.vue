<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v8-dobm9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":255.58,"height":290.11,"top":-1.43};
const content = `<path class="v8-dobm9w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:csharp" /></template>
