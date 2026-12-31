<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rjgh_9bal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rjgh_9bal"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-minus" /></template>
