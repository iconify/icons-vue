<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sf8ng-bzu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sf8ng-bzu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:medusa-logo-filled" /></template>
