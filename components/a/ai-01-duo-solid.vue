<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/g/gmy46yozp.css';
import '../../css/r/rzc1s3bqg.css';
import '../../css/x/xc4afsmlv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="gmy46yozp"/><path class="rzc1s3bqg"/></g><path class="xc4afsmlv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ai-01-duo-solid" /></template>
