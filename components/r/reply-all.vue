<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/a/abfq7rv6m.css';
import '../../css/t/tdcesmbkx.css';
import '../../css/e/ejolcjbze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="abfq7rv6m"/><path class="tdcesmbkx"/><path class="ejolcjbze"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:reply-all" /></template>
