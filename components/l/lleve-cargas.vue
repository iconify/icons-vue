<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x7s_lvscy.css';
import '../../css/v/vvjur2tby.css';
import '../../css/d/dms53wbmr.css';
import '../../css/z/z4fdhk23k.css';
import '../../css/s/svn510c5s.css';
import '../../css/p/p9_2lgblr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":300,"height":300};
const content = `<path class="x7s_lvscy"/><path class="vvjur2tby"/><path class="dms53wbmr"/><path class="z4fdhk23k"/><path class="svn510c5s"/><path class="p9_2lgblr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:lleve-cargas" /></template>
