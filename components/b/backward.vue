<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bi3_pkbgn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bi3_pkbgn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:backward" /></template>
