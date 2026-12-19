<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gply5dbma.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gply5dbma"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-panel-bottom-2" /></template>
