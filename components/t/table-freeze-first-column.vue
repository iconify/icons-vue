<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dn1oxgbbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dn1oxgbbq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-freeze-first-column" /></template>
