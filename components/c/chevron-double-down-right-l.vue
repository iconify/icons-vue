<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jmja06xpw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jmja06xpw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-down-right-l" /></template>
