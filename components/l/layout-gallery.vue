<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lixmjfa7w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lixmjfa7w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-gallery" /></template>
