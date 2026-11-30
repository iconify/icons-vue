<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bq23ccb7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bq23ccb7f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pocketbase-logo" /></template>
