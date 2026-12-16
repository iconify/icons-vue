<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pxyw-abst.css';
import '../../css/x/xggn2lb1d.css';
import '../../css/r/rn7rv6bst.css';
import '../../css/h/h54_a1bhx.css';
import '../../css/e/evrhnijtb.css';
import '../../css/j/j41vs8bnu.css';
import '../../css/b/boyy_bcga.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pxyw-abst wm-shadow"/><path class="wm-k xggn2lb1d"/><path class="rn7rv6bst wm-k"/><path class="h54_a1bhx wm-k"/><path class="evrhnijtb wm-k"/><path class="j41vs8bnu wm-a"/><path class="boyy_bcga wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-pastel:thandai" /></template>
