<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/c/c1784nbdd.css';
import '../../css/o/oj6wuwbve.css';
import '../../css/w/wg05s1fsx.css';
import '../../css/e/eaauecbwj.css';
import '../../css/v/vvx5zcbvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="c1784nbdd wm-shadow"/><path class="oj6wuwbve wm-shadow"/><path class="wg05s1fsx"/><path class="eaauecbwj"/><path class="vvx5zcbvx wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:message-circle-off" /></template>
